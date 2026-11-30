<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jpoe0gsdj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jpoe0gsdj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:singlestore-logo" /></template>
