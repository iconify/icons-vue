<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lw6f1mmli.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lw6f1mmli"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:julia-logo" /></template>
