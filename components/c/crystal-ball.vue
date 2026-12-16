<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ir20jbbmw.css';
import '../../css/b/bbo9-qn3f.css';
import '../../css/m/mba8suh7h.css';
import '../../css/d/dw12vyxcd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ir20jbbmw wm-k"/><path class="bbo9-qn3f wm-k"/><path class="mba8suh7h wm-s"/><path class="dw12vyxcd wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:crystal-ball" /></template>
