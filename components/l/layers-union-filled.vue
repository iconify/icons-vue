<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rmo0irbyv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rmo0irbyv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:layers-union-filled" /></template>
