<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uhar3lb7i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uhar3lb7i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:pentagon-number-8-filled" /></template>
