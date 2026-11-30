<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tzr1a0tho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tzr1a0tho"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:elementary-logo" /></template>
