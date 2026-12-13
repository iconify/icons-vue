<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k-kjnjb3d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k-kjnjb3d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:elephant" /></template>
