<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xo_parbjk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xo_parbjk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:repeat" /></template>
