<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9b_tqett.css';
import '../../css/b/btohyhbdt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="y9b_tqett"/><path class="btohyhbdt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:circle-wordmark" /></template>
