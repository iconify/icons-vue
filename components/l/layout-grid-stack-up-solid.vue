<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yp4v-9bzk.css';
import '../../css/c/cwkpmsbqw.css';
import '../../css/l/l1g6kdbxc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yp4v-9bzk"/><path class="cwkpmsbqw"/><path class="l1g6kdbxc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layout-grid-stack-up-solid" /></template>
