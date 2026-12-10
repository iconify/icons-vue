<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nv9qcacyl.css';
import '../../css/x/x7e0t8bro.css';
import '../../css/i/ijh6tz2bp.css';
import '../../css/l/laz6hpb4c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<g class="nv9qcacyl"><path class="x7e0t8bro"/><path class="ijh6tz2bp"/><path class="laz6hpb4c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:ro-1x1" /></template>
