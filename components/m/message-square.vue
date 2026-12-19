<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eapb0gbra.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eapb0gbra"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square" /></template>
