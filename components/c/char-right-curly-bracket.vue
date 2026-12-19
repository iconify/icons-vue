<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/amn8kaccc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="amn8kaccc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-right-curly-bracket" /></template>
