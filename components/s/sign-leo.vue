<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/togvxp0eq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="togvxp0eq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:sign-leo" /></template>
