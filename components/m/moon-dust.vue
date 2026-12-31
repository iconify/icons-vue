<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fjc3m0vmk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fjc3m0vmk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:moon-dust" /></template>
