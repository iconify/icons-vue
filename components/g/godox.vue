<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vee6qacku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vee6qacku"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:godox" /></template>
