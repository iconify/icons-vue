<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vfrly0r6j.css';
import '../../css/q/qz37xcc-j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vfrly0r6j"/><path clip-rule="evenodd" class="qz37xcc-j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:lightning-thunder-electric-on-duo-solid" /></template>
