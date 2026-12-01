<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nzv84cccv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nzv84cccv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:skull-filled" /></template>
