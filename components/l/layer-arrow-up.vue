<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mdjep3xka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mdjep3xka"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:layer-arrow-up" /></template>
