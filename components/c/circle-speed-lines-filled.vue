<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rfz9cjb4s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rfz9cjb4s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:circle-speed-lines-filled" /></template>
