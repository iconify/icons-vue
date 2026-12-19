<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jii0fufac.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jii0fufac"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:select-minus" /></template>
