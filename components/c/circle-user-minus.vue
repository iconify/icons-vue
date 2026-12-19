<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ic4m_0bbe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ic4m_0bbe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-user-minus" /></template>
