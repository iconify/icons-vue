<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c3m_itbxa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c3m_itbxa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:link-broken" /></template>
