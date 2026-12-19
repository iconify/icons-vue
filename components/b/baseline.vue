<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pg5k8-_bx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pg5k8-_bx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:baseline" /></template>
