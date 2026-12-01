<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ot97cnnjp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ot97cnnjp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:sparkle-2-filled" /></template>
