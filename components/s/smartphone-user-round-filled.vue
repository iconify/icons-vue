<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ers6yypmz.css';
import '../../css/g/g7g7jygva.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ers6yypmz"/><path class="g7g7jygva"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:smartphone-user-round-filled" /></template>
