<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g2btzqrmk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g2btzqrmk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:pentagon-number-1-filled" /></template>
