<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ezv117bbe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ezv117bbe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-compass" /></template>
