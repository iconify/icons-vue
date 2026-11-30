<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rax28z19p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rax28z19p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:a-frame-logo" /></template>
