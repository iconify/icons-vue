<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m6v238bsl.css';
import '../../css/p/pdl47bc4f.css';
import '../../css/b/be0w_g53a.css';
import '../../css/m/m3jlvdbwj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m6v238bsl"/><path class="pdl47bc4f"/><path class="be0w_g53a"/><path class="m3jlvdbwj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:share-01-duo-solid" /></template>
