<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gvjr92dub.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gvjr92dub"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:selection-background" /></template>
