<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gwlnbf8ev.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gwlnbf8ev"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:collapse-chevrons-lines-vert" /></template>
