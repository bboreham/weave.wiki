````
#!/bin/sh
set -e

SCRIPT_VERSION="(unreleased version)"

usage() {
    echo "Usage:"
    echo "testweave launch <containername> <macaddr> [-password <password>] [other-args]"
    echo "testweave link <container1> <container2>"
    echo "testweave connect <container1> <container2>"
    echo "testweave status <containername>"
    exit 1
}

[ $(id -u) = 0 ] || {
    echo "testweave must be run as 'root'" >&2
    exit 1
}

[ $# -gt 0 ] || usage

if [ "$SCRIPT_VERSION" = "(unreleased version)" ] ; then
    IMAGE_VERSION=latest
else
    IMAGE_VERSION=$SCRIPT_VERSION
fi

IMAGE_VERSION=${VERSION:-$IMAGE_VERSION}

BASE_IMAGE=zettio/weave
IMAGE=$BASE_IMAGE:$IMAGE_VERSION
HTTP_PORT=6784

COMMAND=$1
shift 1

# utility function to check whether a command can be executed by the shell
# see http://stackoverflow.com/questions/592620/how-to-check-if-a-program-exists-from-a-bash-script
command_exists () {
    command -v $1 >/dev/null 2>&1
}

http_call() {
    if ! status=$(docker inspect --format='{{.State.Running}} {{.NetworkSettings.IPAddress}}' $1 2>/dev/null); then
        echo "$1 container is not present; have you launched it?" >&2
        return 1
    fi
    case "$status" in
        "true ")
            echo "$1 container has no IP address; is Docker networking enabled?" >&2
            return 1
            ;;
        true*)
            ip="${status#true }"
            ;;
        *)
            echo "$1 container is not running." >&2
            return 1
            ;;
    esac
    shift 1
    http_call_ip $ip "$@"
}

http_call_ip() {
    ip="$1"
    port="$2"
    http_verb="$3"
    url="$4"
    shift 4
    if command_exists curl ; then
        curl -s -X $http_verb "$@" http://$ip:$port$url
    else
        echo "Cannot find curl, which is required for this operation." >&2
        exit 1
    fi
}

# Real work starts here
case "$COMMAND" in
    launch)
        NAME=$1
        MACADDR=$2
        shift 2
        if [ "$1" = "-password" ] ; then
            [ $# -gt 1 ] || usage
            WEAVE_PASSWORD="$2"
            export WEAVE_PASSWORD
            shift 2
        fi
        CONTAINER=$(docker run --name=$NAME --privileged -d \
            -e WEAVE_PASSWORD \
            $WEAVE_DOCKER_ARGS $IMAGE -name $MACADDR -iface lo "$@")
        echo $CONTAINER
        ;;
    link)
        [ $# -eq 2 ] || usage
        C1=$1
        C2=$2
        shift 2
        IP1=$(docker inspect --format='{{.NetworkSettings.IPAddress}}' $C1)
        IP2=$(docker inspect --format='{{.NetworkSettings.IPAddress}}' $C2)
        iptables -I FORWARD -s $IP1 -d $IP2 -j ACCEPT
        iptables -I FORWARD -s $IP2 -d $IP1 -j ACCEPT
        ;;
    unlink)
        [ $# -eq 2 ] || usage
        C1=$1
        C2=$2
        shift 2
        IP1=$(docker inspect --format='{{.NetworkSettings.IPAddress}}' $C1)
        IP2=$(docker inspect --format='{{.NetworkSettings.IPAddress}}' $C2)
        iptables -D FORWARD -s $IP1 -d $IP2 -j ACCEPT
        iptables -D FORWARD -s $IP2 -d $IP1 -j ACCEPT
        ;;
    connect)
        # Note it won't work unless you have done 'link' already
        [ $# -eq 2 ] || usage
        C1=$1
        C2=$2
        shift 2
        IP2=$(docker inspect --format='{{.NetworkSettings.IPAddress}}' $C2)
        http_call $C1 $HTTP_PORT POST /connect -d "peer=$IP2"
        ;;
    status)
        [ $# -eq 1 ] || usage
        CONTAINER_NAME=$1
        shift 1
        http_call $CONTAINER_NAME $HTTP_PORT GET /status
        ;;
    json)
        [ $# -eq 1 ] || usage
        CONTAINER_NAME=$1
        shift 1
        http_call $CONTAINER_NAME $HTTP_PORT GET /topo-json
        ;;
    stopall)
        docker rm -f `docker ps -q`
        ;;
    stop)
        [ $# -eq 1 ] || usage
        CONTAINER_NAME=$1
        shift 1
        if ! docker kill $CONTAINER_NAME >/dev/null 2>&1 ; then
            echo "$CONTAINER_NAME is not running." >&2
        fi
        docker rm -f $CONTAINER_NAME >/dev/null 2>&1 || true
        ;;
    *)
        echo "Unknown testweave command '$COMMAND'" >&2
        usage
        ;;
esac
````
