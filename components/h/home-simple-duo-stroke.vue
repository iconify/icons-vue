<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iq53eobln.css';
import '../../css/e/e3kqj2kge.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iq53eobln"/><path class="e3kqj2kge"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:home-simple-duo-stroke" /></template>
