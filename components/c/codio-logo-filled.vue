<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/du30j7y0z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="du30j7y0z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codio-logo-filled" /></template>
