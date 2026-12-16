<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/do_shrbyn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="do_shrbyn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:chevrons-up-down" /></template>
