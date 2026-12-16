<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xy3hc57fk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xy3hc57fk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:chess-bishop" /></template>
