<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g9_7wbcoy.css';
import '../../css/p/p1ickubyp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g9_7wbcoy"/><path class="p1ickubyp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:search-big-duo-stroke" /></template>
