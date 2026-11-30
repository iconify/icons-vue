<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cyyhjkuyd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cyyhjkuyd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ruby-sinatra-logo" /></template>
