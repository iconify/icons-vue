<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vz8dt9ybv.css';
import '../../css/l/lf2qgm4qt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="vz8dt9ybv"/><path class="lf2qgm4qt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:screenmeet-light" /></template>
