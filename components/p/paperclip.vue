<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pdl_3987i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pdl_3987i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:paperclip" /></template>
