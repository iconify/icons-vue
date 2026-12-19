<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dniti_plu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dniti_plu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:price-tag" /></template>
