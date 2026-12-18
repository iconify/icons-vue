<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oiyh6hbpf.css';
import '../../css/m/m3nn8oq8s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oiyh6hbpf"/><path class="m3nn8oq8s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medical-cross-duo-stroke" /></template>
