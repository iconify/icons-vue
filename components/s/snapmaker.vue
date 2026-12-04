<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/giyp4mbra.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="giyp4mbra"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:snapmaker" /></template>
