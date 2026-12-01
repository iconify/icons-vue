<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/trl0c9b-g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="trl0c9b-g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:dots-circle-horizontal-filled" /></template>
