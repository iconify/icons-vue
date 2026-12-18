<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/atkrmdy9c.css';
import '../../css/g/gh8bk1b1k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="atkrmdy9c"/><path class="gh8bk1b1k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:log-in-right-duo-stroke" /></template>
