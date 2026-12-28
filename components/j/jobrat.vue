<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vnq-xj-pn.css';
import '../../css/d/d7ktt6bfn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<rect class="vnq-xj-pn"/><path class="d7ktt6bfn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jobrat" /></template>
