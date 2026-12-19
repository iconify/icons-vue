<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/soh41ubqw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="soh41ubqw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:wallet" /></template>
