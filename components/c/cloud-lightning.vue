<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w72k1i92x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w72k1i92x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-lightning" /></template>
