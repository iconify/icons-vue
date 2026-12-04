<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bklm7n6on.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":3000,"height":500.088};
const content = `<path class="bklm7n6on"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:chanel" /></template>
