<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mvy2mlblk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mvy2mlblk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:meteor-2" /></template>
