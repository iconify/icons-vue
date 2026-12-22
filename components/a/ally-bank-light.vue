<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wusjn4bla.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":300,"height":171};
const content = `<path class="wusjn4bla"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:ally-bank-light" /></template>
