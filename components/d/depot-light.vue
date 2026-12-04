<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yi5u0kb5v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":210,"height":210};
const content = `<path class="yi5u0kb5v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:depot-light" /></template>
