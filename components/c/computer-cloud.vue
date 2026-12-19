<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sdt10lbgx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sdt10lbgx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:computer-cloud" /></template>
