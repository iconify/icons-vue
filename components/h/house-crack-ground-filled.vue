<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kjmmp5e5y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="kjmmp5e5y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:house-crack-ground-filled" /></template>
