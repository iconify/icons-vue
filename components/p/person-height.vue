<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yiobxacpn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yiobxacpn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:person-height" /></template>
