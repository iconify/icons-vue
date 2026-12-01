<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bqqb31bid.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bqqb31bid"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:box-model-2-filled" /></template>
