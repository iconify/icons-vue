<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/ph1s8mlqw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ph1s8mlqw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:ux-circle-filled" /></template>
