<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r5fgpsbja.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r5fgpsbja"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:rating-14-plus-filled" /></template>
