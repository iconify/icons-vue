<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tf4zx1bcl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tf4zx1bcl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:lens-concave-filled" /></template>
