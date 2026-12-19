<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dxrxux03s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dxrxux03s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:recycle-circle-cw" /></template>
