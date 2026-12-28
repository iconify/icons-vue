<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ngx9qd-3e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ngx9qd-3e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:imba" /></template>
