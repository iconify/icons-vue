<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xf-d8mbgt.css';
import '../../css/h/hfez4aczj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":1065,"height":300};
const content = `<path class="xf-d8mbgt"/><path class="hfez4aczj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:asml" /></template>
