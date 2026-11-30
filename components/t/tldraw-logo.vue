<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kaiqmff1s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kaiqmff1s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:tldraw-logo" /></template>
