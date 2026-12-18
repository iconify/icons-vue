<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tu1hs3g6z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tu1hs3g6z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:spotify" /></template>
