<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dcgz0gwdw.css';
import '../../css/q/qm684vbzq.css';
import '../../css/z/zwqk2vg2r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<circle class="dcgz0gwdw"/><path class="qm684vbzq"/><path class="zwqk2vg2r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:sable-matrix" /></template>
