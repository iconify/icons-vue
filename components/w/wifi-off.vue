<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n0d-8bc5v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n0d-8bc5v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:wifi-off" /></template>
