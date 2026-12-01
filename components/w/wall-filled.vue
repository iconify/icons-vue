<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/or_r5cbnu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="or_r5cbnu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:wall-filled" /></template>
