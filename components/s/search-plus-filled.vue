<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xv3e-4ber.css';
import '../../css/j/j1u60nbth.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xv3e-4ber"/><path class="j1u60nbth"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:search-plus-filled" /></template>
