<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mjhx_yb_c.css';
import '../../css/z/z81nucj4v.css';
import '../../css/q/q43y6bbsh.css';
import '../../css/n/nx-r6rbug.css';
import '../../css/f/fe1zx_51w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="mjhx_yb_c"/><path class="z81nucj4v"/><path class="q43y6bbsh"/><path class="nx-r6rbug"/><path class="fe1zx_51w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="gcp:mandiant" /></template>
