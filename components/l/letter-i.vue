<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cisefi82e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cisefi82e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:letter-i" /></template>
