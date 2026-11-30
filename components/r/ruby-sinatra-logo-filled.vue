<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s_r9ib8eu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s_r9ib8eu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ruby-sinatra-logo-filled" /></template>
