<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/szol6ibaj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="szol6ibaj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sidebar-bottom-open" /></template>
