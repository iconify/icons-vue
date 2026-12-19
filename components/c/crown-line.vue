<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vtvnh5bje.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vtvnh5bje"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:crown-line" /></template>
