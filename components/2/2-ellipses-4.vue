<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/am6ra7bef.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="am6ra7bef"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:2-ellipses-4" /></template>
