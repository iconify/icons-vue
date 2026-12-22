<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q96m5-bia.css';
import '../../css/s/syh4mcczy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q96m5-bia"/><path clip-rule="evenodd" class="syh4mcczy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:wardrobe-filled" /></template>
