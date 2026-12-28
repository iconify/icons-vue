<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/br2canseg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="br2canseg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:leather-off-filled" /></template>
