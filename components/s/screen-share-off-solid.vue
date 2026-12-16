<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n1lsf0bnc.css';
import '../../css/j/j0m5h4i8l.css';
import '../../css/c/ca41k3b-d.css';
import '../../css/c/cda95ce2k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="n1lsf0bnc"><path class="j0m5h4i8l"/><path class="ca41k3b-d wm-a"/><path class="cda95ce2k wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:screen-share-off-solid" /></template>
