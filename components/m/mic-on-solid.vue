<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sii53yb0v.css';
import '../../css/g/gj983qbjb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sii53yb0v"/><path class="gj983qbjb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:mic-on-solid" /></template>
