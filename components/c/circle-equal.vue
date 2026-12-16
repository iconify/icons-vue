<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f9m17_bxo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f9m17_bxo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="hugeicons:circle-equal" /></template>
