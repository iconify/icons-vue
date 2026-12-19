<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/prrvavbuz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="prrvavbuz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:tag-user-bold" /></template>
