<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/abwa4u3ye.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="abwa4u3ye"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-align-vert-br" /></template>
