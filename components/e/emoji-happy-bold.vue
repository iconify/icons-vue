<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fwdoxtbes.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fwdoxtbes"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:emoji-happy-bold" /></template>
