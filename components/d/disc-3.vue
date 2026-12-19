<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gz0mm751c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gz0mm751c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:disc-3" /></template>
