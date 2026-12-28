<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gt2vxge_h.css';
import '../../css/l/lfy-8ry3b.css';
import '../../css/x/xh5d6ybmz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="gt2vxge_h"/><path class="lfy-8ry3b"/><path class="xh5d6ybmz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:cm-4x3" /></template>
