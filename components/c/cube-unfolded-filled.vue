<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tfh0_p93k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tfh0_p93k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:cube-unfolded-filled" /></template>
