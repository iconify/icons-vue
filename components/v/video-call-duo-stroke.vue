<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bzds2mnpm.css';
import '../../css/e/eu1wpcb6n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bzds2mnpm"/><path class="eu1wpcb6n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:video-call-duo-stroke" /></template>
