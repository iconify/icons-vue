<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vfoa3oseb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vfoa3oseb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:keyboard-backspace-right" /></template>
