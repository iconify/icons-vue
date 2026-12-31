<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tcnrv193j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tcnrv193j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user-off" /></template>
