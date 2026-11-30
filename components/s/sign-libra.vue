<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zjr6nbcwk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zjr6nbcwk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:sign-libra" /></template>
