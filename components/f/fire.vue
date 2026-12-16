<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g240mg6bl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g240mg6bl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:fire" /></template>
