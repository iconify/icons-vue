<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/muaxmfcwd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="muaxmfcwd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-clapperboard-pencil" /></template>
