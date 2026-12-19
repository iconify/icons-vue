<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vpfo6nb3l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vpfo6nb3l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-almost-equal" /></template>
