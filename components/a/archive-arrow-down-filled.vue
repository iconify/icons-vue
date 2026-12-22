<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gd1k4rbqr.css';
import '../../css/h/h8o_l4bqk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="gd1k4rbqr"/><path class="h8o_l4bqk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:archive-arrow-down-filled" /></template>
