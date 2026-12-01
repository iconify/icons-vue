<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/svj928qnv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="svj928qnv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:square-half-filled" /></template>
