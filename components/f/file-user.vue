<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pob30gbxo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pob30gbxo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-user" /></template>
