<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vf7_o8btk.css';
import '../../css/f/fqwic9wue.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="vf7_o8btk"/><path class="fqwic9wue"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:balcony-filled" /></template>
