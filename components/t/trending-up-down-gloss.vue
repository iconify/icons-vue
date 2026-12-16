<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tuthlyb_t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tuthlyb_t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:trending-up-down-gloss" /></template>
