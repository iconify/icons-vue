<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gw094l2zx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gw094l2zx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-code" /></template>
