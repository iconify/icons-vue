<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gpj0-jbei.css';
import '../../css/p/p6lp08b6k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="gpj0-jbei"/><path class="p6lp08b6k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:zabbix" /></template>
