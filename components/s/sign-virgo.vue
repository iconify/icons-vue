<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pzwtobbeh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pzwtobbeh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:sign-virgo" /></template>
