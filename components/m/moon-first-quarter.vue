<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d0il21bhk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d0il21bhk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:moon-first-quarter" /></template>
