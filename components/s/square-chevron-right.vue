<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/apbtlob4f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="apbtlob4f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-right" /></template>
