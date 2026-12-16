<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/blufyab_o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="blufyab_o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:book-open" /></template>
